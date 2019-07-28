Python Code for spot options:

    class SpotOptions(object):
        """Manage options available for spot finding and analysis
    
        Mainly, this manages the keyword options to the findSpotsOmegaStack()
        static method in the Spots class.
        """
        #
        # call to findSpotsOmegaStack for reference:
        #
        ### def findSpotsOmegaStack(reader, 
        ###                         nFrames,
        ###                         threshold, minPx, 
        ###                         discardAtBounds=True,
        ###                         keepWithinBBox=True,
        ###                         overlapPixelDistance=None,
        ###                         nframesLump=1, # probably get rid of this eventually
        ###                         padOmega=True,
        ###                         padSpot=True,
        ###                         debug=False, pw=None):
        
        def __init__(self):
            """SpotOptions Constructor"""
            #
            self.thresh = 1000 # need reasonable initial value
    	self.minPix = 4
            self.discardAtBounds = False
            self.overlap = 1 # overlapPixelDistance=overlap,
            #
            return
        #
        # ============================== API
        #
    
        #
        pass  # end class
